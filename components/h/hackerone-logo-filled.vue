<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kxzqa4bou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kxzqa4bou"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hackerone-logo-filled" /></template>
