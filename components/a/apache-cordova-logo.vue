<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xjkvod1pt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xjkvod1pt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-cordova-logo" /></template>
