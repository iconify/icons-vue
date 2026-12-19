<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qg4g-0bpk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qg4g-0bpk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-sparkle-3" /></template>
