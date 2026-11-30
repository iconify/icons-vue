<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pw92veb8w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pw92veb8w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gcore-logo-filled" /></template>
