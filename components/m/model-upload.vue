<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iz-tn86nv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iz-tn86nv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:model-upload" /></template>
