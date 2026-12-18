<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rhn4zcrae.css';
import '../../css/w/wmht2jbmu.css';
import '../../css/j/jphfxrbef.css';
import '../../css/k/kxq4qqb2u.css';
import '../../css/x/xlryadbwv.css';
import '../../css/p/p-oynpbed.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rhn4zcrae"/><path class="wmht2jbmu"/><path class="jphfxrbef"/><path class="kxq4qqb2u"/><path class="xlryadbwv"/><path class="p-oynpbed"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:address-book" /></template>
