<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y7x6i3bbq.css';
import '../../css/c/cygnk2yir.css';
import '../../css/i/iubxm5btv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y7x6i3bbq"/><path class="cygnk2yir"/><path class="iubxm5btv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:token-contrast" /></template>
