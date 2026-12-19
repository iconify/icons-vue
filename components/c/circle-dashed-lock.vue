<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kcxk_4e2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kcxk_4e2h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-lock" /></template>
