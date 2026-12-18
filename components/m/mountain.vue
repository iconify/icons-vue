<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kq30lgttv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kq30lgttv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:mountain" /></template>
