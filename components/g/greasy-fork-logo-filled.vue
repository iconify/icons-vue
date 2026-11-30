<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ltgus9bmx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ltgus9bmx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:greasy-fork-logo-filled" /></template>
