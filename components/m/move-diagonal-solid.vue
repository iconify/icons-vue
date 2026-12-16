<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ryap_34sg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ryap_34sg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:move-diagonal-solid" /></template>
