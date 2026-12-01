<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pufv5acbs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pufv5acbs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-plus-filled" /></template>
