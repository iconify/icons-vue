<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/ql_ybidej.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ql_ybidej"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codeforces-logo-filled" /></template>
