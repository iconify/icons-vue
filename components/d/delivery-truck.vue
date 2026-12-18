<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fr_kmybpc.css';
import '../../css/b/bcn0mhx1l.css';
import '../../css/s/ssxvwii7s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fr_kmybpc"/><path class="bcn0mhx1l"/><path class="ssxvwii7s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:delivery-truck" /></template>
