## Classes

* artist : pk_artist, name, gender, origin, birth_date, death_date, fk_organisation, fk_miniature

* geographical_place : pk_geographical_place, name, period, description

* manuscript : pk_manuscript, rating, title, country, production_date, fk_artist, fk_miniature, fk_text, fk_sponsor, fk_woman

* miniature : pk_miniature, legend, description, woman_presence, fk_text, fk_woman

* organisation : pk_organisation, name, definition, fk_geographical_place

* sponsor : pk_sponsor, name, gender, birth_date, death_date, social_statut, fk_geographical_place, fk_manuscript, fk_organisation, fk_artist

* text : pk_text, language, country, date, theme, fk_woman

* woman : pk_woman, name, surname, description, social_statut, iconography