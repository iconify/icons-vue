<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/d/duye1mb5h.css';
import '../../css/u/um2j3r4gv.css';
import '../../css/r/rrnldlbmn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="duye1mb5h"/><path class="um2j3r4gv wm-k"/><path class="rrnldlbmn wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:egg-fried-sketch" /></template>
