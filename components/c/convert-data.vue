<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l6665perm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l6665perm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:convert-data" /></template>
