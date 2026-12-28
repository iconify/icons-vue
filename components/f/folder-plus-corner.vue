<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nqe-71bgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nqe-71bgo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:folder-plus-corner" /></template>
