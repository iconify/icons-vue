<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tc69bf74q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tc69bf74q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:yii-logo-filled" /></template>
