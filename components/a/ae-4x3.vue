<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l7p60cbeu.css';
import '../../css/v/v18c9fbau.css';
import '../../css/r/r38kscbse.css';
import '../../css/w/wpk2fcbwj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="l7p60cbeu"/><path class="v18c9fbau"/><path class="r38kscbse"/><path class="wpk2fcbwj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ae-4x3" /></template>
