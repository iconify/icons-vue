<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/whlizj27x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="whlizj27x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:echo-dot-max" /></template>
