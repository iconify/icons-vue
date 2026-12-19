<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vzn4vkkbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vzn4vkkbq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-2-rows" /></template>
