<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j_jqb7yhi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j_jqb7yhi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:money-bag-yen" /></template>
