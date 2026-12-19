<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p8xbxid5i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p8xbxid5i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-checkbox-indeterminate" /></template>
