<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sfuyqj3rc.css';
import '../../css/p/p_flhjbml.css';
import '../../css/r/rzd-44bja.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sfuyqj3rc"/><circle class="p_flhjbml"/><path class="rzd-44bja"/><line x1="14.5" x2="18" y1="10" y2="10"/><line x1="14.5" x2="18" y1="14" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:contact-card" /></template>
