<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pcoi37b9z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pcoi37b9z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:setting-bold" /></template>
