<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cgny-gb2b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgny-gb2b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ha-switchover" /></template>
