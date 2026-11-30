<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tqt1zlicz.css';
import '../../css/u/u9lkcvp8c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tqt1zlicz"/><path class="u9lkcvp8c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:rows-2-plus-bottom-filled" /></template>
