<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wyhn-tb3g.css';
import '../../css/y/yn_top7jb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="wyhn-tb3g"/><path class="yn_top7jb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:freebsd-wordmark" /></template>
