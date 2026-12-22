<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bilgr2bxw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bilgr2bxw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:x" /></template>
