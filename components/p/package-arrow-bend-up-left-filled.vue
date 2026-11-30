<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e2270_bwc.css';
import '../../css/e/ensoy8-wd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e2270_bwc"/><path clip-rule="evenodd" class="ensoy8-wd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:package-arrow-bend-up-left-filled" /></template>
