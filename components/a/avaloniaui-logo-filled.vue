<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fm91-eb_p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fm91-eb_p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:avaloniaui-logo-filled" /></template>
