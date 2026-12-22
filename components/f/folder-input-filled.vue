<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ehsgnwsct.css';
import '../../css/y/y23_cvtif.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ehsgnwsct"/><path class="y23_cvtif"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:folder-input-filled" /></template>
