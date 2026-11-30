<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ynvl2vb5s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ynvl2vb5s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rive-logo-filled" /></template>
