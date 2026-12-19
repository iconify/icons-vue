<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kp3tw0bhx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kp3tw0bhx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:delete-trash-close" /></template>
