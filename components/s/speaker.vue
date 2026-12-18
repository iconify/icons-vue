<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/u/udgt8jbvl.css';
import '../../css/d/dcnu9ccyf.css';
import '../../css/o/okcjb39hk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="udgt8jbvl"/><path class="dcnu9ccyf"/><path class="okcjb39hk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:speaker" /></template>
