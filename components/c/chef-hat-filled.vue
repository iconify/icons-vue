<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pruqp-bsc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pruqp-bsc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:chef-hat-filled" /></template>
