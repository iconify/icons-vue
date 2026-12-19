<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kag9-eldv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kag9-eldv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-user-plus" /></template>
