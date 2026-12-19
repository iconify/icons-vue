<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nfzx62vya.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nfzx62vya"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-input-number-2" /></template>
