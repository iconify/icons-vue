<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ffxu8wb1z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ffxu8wb1z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:fireworks" /></template>
