<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/afan6ob-g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="afan6ob-g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:firefox-browser-logo" /></template>
