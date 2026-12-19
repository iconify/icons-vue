<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yr_f6ltmp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yr_f6ltmp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:fireworks-2" /></template>
