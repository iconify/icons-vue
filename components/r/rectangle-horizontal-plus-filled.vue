<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/whx53_emw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="whx53_emw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:rectangle-horizontal-plus-filled" /></template>
