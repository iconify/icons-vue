<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/znfrbomqm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="znfrbomqm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-cross-sheet-reference" /></template>
