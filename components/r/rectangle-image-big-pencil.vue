<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nc2phfu8l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nc2phfu8l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-big-pencil" /></template>
