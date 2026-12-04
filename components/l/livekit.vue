<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n9advcbul.css';
import '../../css/e/ehwd2nlol.css';
import '../../css/l/l5mfd2bpp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="n9advcbul"/><path class="ehwd2nlol"/><path class="l5mfd2bpp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:livekit" /></template>
