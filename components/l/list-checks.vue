<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lua48flmn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lua48flmn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:list-checks" /></template>
