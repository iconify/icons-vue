<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mt04kmbnx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mt04kmbnx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:greasy-fork-logo" /></template>
