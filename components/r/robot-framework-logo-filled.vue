<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ngk31pt0w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ngk31pt0w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:robot-framework-logo-filled" /></template>
