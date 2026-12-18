<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l608c-brj.css';
import '../../css/w/wjzc_8bav.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l608c-brj"/><path class="wjzc_8bav"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:clock-duo-solid" /></template>
