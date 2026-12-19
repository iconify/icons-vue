<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z6_271kjv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z6_271kjv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:window-macos" /></template>
