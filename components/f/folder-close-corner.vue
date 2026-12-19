<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o-6llsb-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o-6llsb-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-close-corner" /></template>
