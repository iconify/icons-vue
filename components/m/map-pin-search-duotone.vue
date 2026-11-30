<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/i/in6frnj0y.css';
import '../../css/u/ul95ky88d.css';
import '../../css/g/g-kmxqb-l.css';
import '../../css/n/n73pbuwgr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="in6frnj0y"/><path class="ul95ky88d"/><path class="g-kmxqb-l"/><path class="n73pbuwgr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:map-pin-search-duotone" /></template>
