<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yq_ie3i2n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yq_ie3i2n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:i18next-logo" /></template>
