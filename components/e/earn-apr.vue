<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/w/wg5rnjzkx.css';
import '../../css/s/s8237eb3c.css';
import '../../css/d/d1skldbat.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="wg5rnjzkx"/><path class="s8237eb3c"/><path class="d1skldbat"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:earn-apr" /></template>
