<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q-d41mbfa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-d41mbfa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flower-5" /></template>
