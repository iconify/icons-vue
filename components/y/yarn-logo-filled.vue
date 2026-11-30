<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/axl_mlb-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="axl_mlb-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:yarn-logo-filled" /></template>
