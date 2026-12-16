<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q8doyhixy.css';
import '../../css/q/q40gw3dyh.css';
import '../../css/c/ci9h1actt.css';
import '../../css/s/s__7uh7io.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<linearGradient id="SVGDjr8FeWf" x2="512" y2="512" gradientUnits="userSpaceOnUse"><stop offset="0" class="q8doyhixy"/><stop offset="1" class="q40gw3dyh"/></linearGradient><rect fill="url(#SVGDjr8FeWf)" class="ci9h1actt"/><path class="s__7uh7io"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:einvault" /></template>
