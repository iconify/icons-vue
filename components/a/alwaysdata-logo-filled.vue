<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rlygufbsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rlygufbsp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:alwaysdata-logo-filled" /></template>
