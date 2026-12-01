<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x42kxhbas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x42kxhbas"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:shadow-filled" /></template>
