<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bnl_aacrw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bnl_aacrw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:heart" /></template>
