<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sz2v316ng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sz2v316ng"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:rectangle-vertical-filled" /></template>
