<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ki5229_eh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ki5229_eh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ktor-logo-filled" /></template>
