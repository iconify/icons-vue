<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n22x1p3ga.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n22x1p3ga"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dialogflow-logo-filled" /></template>
