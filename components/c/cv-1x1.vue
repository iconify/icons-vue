<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/legjkilho.css';
import '../../css/d/d79ru3bml.css';
import '../../css/h/heh95ab7x.css';
import '../../css/m/me0wbo9yd.css';
import '../../css/y/y1-rrbp5t.css';
import '../../css/j/jtw9lw42j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="legjkilho"/><path class="d79ru3bml"/><path class="heh95ab7x"/><path class="me0wbo9yd"/><path class="y1-rrbp5t"/><path class="jtw9lw42j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cv-1x1" /></template>
