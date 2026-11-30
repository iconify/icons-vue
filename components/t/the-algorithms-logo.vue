<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zibm6nbfv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zibm6nbfv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:the-algorithms-logo" /></template>
