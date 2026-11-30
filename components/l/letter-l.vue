<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pe0o5znao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pe0o5znao"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-l" /></template>
