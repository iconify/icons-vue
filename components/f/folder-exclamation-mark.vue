<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kq5m_3kmc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kq5m_3kmc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-exclamation-mark" /></template>
