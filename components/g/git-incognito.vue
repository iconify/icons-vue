<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/klta4wbnx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":64,"height":64};
const content = `<path class="klta4wbnx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:git-incognito" /></template>
