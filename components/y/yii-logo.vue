<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p0r5lbc6f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p0r5lbc6f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:yii-logo" /></template>
