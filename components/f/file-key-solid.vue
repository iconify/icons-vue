<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lpqgv39-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lpqgv39-x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-key-solid" /></template>
