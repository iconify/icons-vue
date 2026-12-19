<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h17ye_qqn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h17ye_qqn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:wallet-3" /></template>
