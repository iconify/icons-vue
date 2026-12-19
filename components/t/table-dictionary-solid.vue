<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xzyi4pb0l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xzyi4pb0l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:table-dictionary-solid" /></template>
