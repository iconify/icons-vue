<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g3f8jqbbw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g3f8jqbbw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-input-password-3" /></template>
