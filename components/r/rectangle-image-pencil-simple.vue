<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zzu5zh6_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zzu5zh6_l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-pencil-simple" /></template>
