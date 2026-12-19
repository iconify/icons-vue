<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c9g-cnwtg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c9g-cnwtg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-brackets-square-dot" /></template>
