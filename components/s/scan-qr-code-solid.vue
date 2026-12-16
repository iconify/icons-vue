<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bi673cb-h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bi673cb-h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:scan-qr-code-solid" /></template>
