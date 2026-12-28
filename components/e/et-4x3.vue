<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/csp16ub9m.css';
import '../../css/b/bmn2jwbgq.css';
import '../../css/e/e0rkbkhfr.css';
import '../../css/g/gzvk8k5xy.css';
import '../../css/a/azsk5kbgs.css';
import '../../css/z/z1gp_hbpk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="csp16ub9m"/><path class="bmn2jwbgq"/><path class="e0rkbkhfr"/><g transform="translate(320 240)scale(1.33333)"><circle class="gzvk8k5xy"/><g id="SVGuFjNScNY"><path class="azsk5kbgs"/><path class="z1gp_hbpk"/></g><use width="100%" height="100%" href="#SVGuFjNScNY" transform="rotate(72)"/><use width="100%" height="100%" href="#SVGuFjNScNY" transform="rotate(144)"/><use width="100%" height="100%" href="#SVGuFjNScNY" transform="rotate(-144)"/><use width="100%" height="100%" href="#SVGuFjNScNY" transform="rotate(-72)"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:et-4x3" /></template>
