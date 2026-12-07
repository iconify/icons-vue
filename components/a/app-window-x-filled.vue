<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a_3pxtq3l.css';
import '../../css/x/xomsf6buj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="a_3pxtq3l"/><path class="xomsf6buj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:app-window-x-filled" /></template>
