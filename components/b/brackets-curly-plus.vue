<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c7zwxwxfk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c7zwxwxfk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-curly-plus" /></template>
