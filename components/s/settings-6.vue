<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ui3zn1a5i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ui3zn1a5i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:settings-6" /></template>
