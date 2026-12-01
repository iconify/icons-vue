<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a-z-9l33o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a-z-9l33o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:wash-dry-2-filled" /></template>
