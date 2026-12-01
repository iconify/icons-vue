<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zk-u-ukwn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zk-u-ukwn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-square-filled" /></template>
