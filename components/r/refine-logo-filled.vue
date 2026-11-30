<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u-hr5_qpv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u-hr5_qpv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:refine-logo-filled" /></template>
