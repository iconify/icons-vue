<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pt-h2tx4u.css';
import '../../css/e/e40qhdb0j.css';
import '../../css/g/gpxdmfbec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pt-h2tx4u"/><path class="e40qhdb0j"/><path class="gpxdmfbec"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:rss" /></template>
