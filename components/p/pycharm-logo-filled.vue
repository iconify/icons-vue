<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jp3240bkk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jp3240bkk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pycharm-logo-filled" /></template>
