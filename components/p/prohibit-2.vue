<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/caet4pbhv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="caet4pbhv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:prohibit-2" /></template>
