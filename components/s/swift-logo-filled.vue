<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b_mqenlqt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b_mqenlqt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:swift-logo-filled" /></template>
