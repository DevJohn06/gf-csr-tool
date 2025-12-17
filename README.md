Setting up supabase .env

Create Table

========this table is for Entries of channel code===========

create table public.entries (
id bigint generated always as identity not null,
channel_codes text null,
verticals text null,
geos text null,
remarks text null,
created_at timestamp without time zone null default now(),
constraint entries_pkey primary key (id)
) TABLESPACE pg_default;

========this table is for user using username to login===========

create table public.profiles (
id uuid not null,
username text not null,
email text not null,
created_at timestamp without time zone null default now(),
constraint profiles_pkey primary key (id),
constraint profiles_username_key unique (username),
constraint profiles_id_fkey foreign KEY (id) references auth.users (id) on delete CASCADE
) TABLESPACE pg_default;

========this table is for saving region===========

create table public.regions (
id uuid not null default gen_random_uuid (),
name text not null,
created_at timestamp without time zone null default now(),
constraint regions_pkey primary key (id)
) TABLESPACE pg_default;

========this table is for saving payment method===========

create table public.payment_methods (
id uuid not null default gen_random_uuid (),
region_id uuid null,
payment_method text not null,
payment_type text not null,
min_payin numeric null,
max_payin numeric null,
min_payout numeric null,
max_payout numeric null,
created_at timestamp without time zone null default now(),
constraint payment_methods_pkey primary key (id),
constraint payment_methods_region_id_fkey foreign KEY (region_id) references regions (id) on delete CASCADE
) TABLESPACE pg_default;
