<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b4rbrredi.css';
import '../../css/z/zoxpwbb0y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="b4rbrredi"/><path class="zoxpwbb0y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:app-window-plus-filled" /></template>
