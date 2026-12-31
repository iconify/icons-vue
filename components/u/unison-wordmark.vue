<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p4x0fxg-e.css';
import '../../css/v/v4m1sab5m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="p4x0fxg-e"/><path class="v4m1sab5m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:unison-wordmark" /></template>
