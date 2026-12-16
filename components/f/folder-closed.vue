<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/z/z9fd8bcwg.css';
import '../../css/r/rjxanykkr.css';
import '../../css/b/bj2g1lbpz.css';
import '../../css/h/hp4wguy7l.css';
import '../../css/g/gd-4lp1pp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="wm-k z9fd8bcwg"/><path class="rjxanykkr wm-shine"/><path class="bj2g1lbpz wm-shine"/><path class="hp4wguy7l wm-shine"/><path class="gd-4lp1pp wm-shine"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-lunar:folder-closed" /></template>
