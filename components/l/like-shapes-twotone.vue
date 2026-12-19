<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/k/ks7h6h1mk.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/i/id1ey5b1a.css';
import '../../css/m/mtcbmcb5q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="ks7h6h1mk"/><g class="n52mgrb1s"><path class="id1ey5b1a"/><path class="mtcbmcb5q"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:like-shapes-twotone" /></template>
