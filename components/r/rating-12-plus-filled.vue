<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/apx11acmk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="apx11acmk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rating-12-plus-filled" /></template>
