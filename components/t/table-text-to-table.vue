<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n8mi_jbxn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n8mi_jbxn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-text-to-table" /></template>
