<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/v/vcbykshbt.css';
import '../../css/f/f_kxisbsf.css';
import '../../css/l/l21m9hbui.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="vcbykshbt"/><path class="f_kxisbsf"/><path class="l21m9hbui"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:mail-star" /></template>
