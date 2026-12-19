<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s68zbzb0d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s68zbzb0d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:loader-10" /></template>
