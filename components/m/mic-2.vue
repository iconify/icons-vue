<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q9x_0dbis.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q9x_0dbis"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mic-2" /></template>
