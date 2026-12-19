<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cz2pveb6n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cz2pveb6n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flask" /></template>
