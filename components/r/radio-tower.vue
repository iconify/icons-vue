<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/f/fqco056wn.css';
import '../../css/p/p5codrakh.css';
import '../../css/h/hll6_jbah.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="fqco056wn wm-shadow"/><path class="p5codrakh wm-shadow"/><path class="hll6_jbah"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:radio-tower" /></template>
