<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n2yzh5h5o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n2yzh5h5o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:multiple-cross-cancel-circle" /></template>
