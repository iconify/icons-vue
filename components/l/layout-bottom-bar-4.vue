<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oai-87bsw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oai-87bsw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-bottom-bar-4" /></template>
