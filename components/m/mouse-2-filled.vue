<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ajwld_udn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ajwld_udn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mouse-2-filled" /></template>
