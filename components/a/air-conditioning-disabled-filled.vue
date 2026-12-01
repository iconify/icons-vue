<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gb9u9_mvw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gb9u9_mvw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:air-conditioning-disabled-filled" /></template>
